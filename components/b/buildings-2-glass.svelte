<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uqzyedbjj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uqzyedbjj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:buildings-2-glass" {...props}></Icon>
