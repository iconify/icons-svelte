<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s19eiptpc.css';
import '../../css/z/ztrcj4_qo.css';
import '../../css/q/qyvf5w1lz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<rect class="s19eiptpc"/><path class="ztrcj4_qo"/><path class="qyvf5w1lz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:keptbox" {...props}></Icon>
