<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lsa2gvb3o.css';
import '../../css/z/zaapd9bsj.css';
import '../../css/u/utph9bc6y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lsa2gvb3o"/><path class="zaapd9bsj"/><path class="utph9bc6y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:cctv-duo-solid" {...props}></Icon>
