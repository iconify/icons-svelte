<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/le_d4ob6m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="le_d4ob6m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:car-front" {...props}></Icon>
