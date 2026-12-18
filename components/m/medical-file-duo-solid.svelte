<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eq0x5bw-p.css';
import '../../css/x/x9he-gfvq.css';
import '../../css/m/m0mm7cbea.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eq0x5bw-p"/><path class="x9he-gfvq"/><path class="m0mm7cbea"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:medical-file-duo-solid" {...props}></Icon>
