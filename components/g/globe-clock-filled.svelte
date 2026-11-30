<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fmej8cbue.css';
import '../../css/d/dm5hz-bhu.css';
import '../../css/s/sorjy7kbs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fmej8cbue"/><path clip-rule="evenodd" class="dm5hz-bhu"/><path class="sorjy7kbs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:globe-clock-filled" {...props}></Icon>
