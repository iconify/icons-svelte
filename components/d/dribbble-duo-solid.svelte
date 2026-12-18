<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ci958qv5r.css';
import '../../css/k/k72qlvode.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ci958qv5r"/><path class="k72qlvode"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:dribbble-duo-solid" {...props}></Icon>
