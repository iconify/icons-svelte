<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m1be_5t2l.css';
import '../../css/s/sb6mvwbeu.css';
import '../../css/c/cywk83mth.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="m1be_5t2l"/><path class="sb6mvwbeu"/><path class="cywk83mth"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:cz-1x1" {...props}></Icon>
