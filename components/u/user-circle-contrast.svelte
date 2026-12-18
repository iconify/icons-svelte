<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ci958qv5r.css';
import '../../css/q/q7q54zb_g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ci958qv5r"/><path class="q7q54zb_g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:user-circle-contrast" {...props}></Icon>
