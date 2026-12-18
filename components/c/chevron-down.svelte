<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bl6-9tn-w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bl6-9tn-w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chevron-down" {...props}></Icon>
