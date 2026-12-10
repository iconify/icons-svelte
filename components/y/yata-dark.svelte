<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/laanjer_j.css';
import '../../css/z/z_elfabki.css';
import '../../css/y/y88dd2h5d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="laanjer_j"/><path class="z_elfabki"/><path class="y88dd2h5d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:yata-dark" {...props}></Icon>
