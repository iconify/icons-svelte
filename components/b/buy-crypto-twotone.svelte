<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hkcrf_zod.css';
import '../../css/q/qsn4a2beh.css';
import '../../css/l/l5kc6jb4t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hkcrf_zod"/><path class="qsn4a2beh"/><path class="l5kc6jb4t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:buy-crypto-twotone" {...props}></Icon>
