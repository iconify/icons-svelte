<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pds0xubfw.css';
import '../../css/m/m-r802bee.css';
import '../../css/c/c6h3u_b7o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pds0xubfw"/><path class="m-r802bee"/><path class="c6h3u_b7o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:medical-thermometer-duo-stroke" {...props}></Icon>
