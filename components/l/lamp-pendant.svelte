<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/csg3idfaz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="csg3idfaz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:lamp-pendant" {...props}></Icon>
