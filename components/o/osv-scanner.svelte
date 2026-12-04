<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ypp8rvd_o.css';
import '../../css/y/y9fxnc-sk.css';
import '../../css/q/qsa1mwkvw.css';
import '../../css/m/mz737w0my.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<circle class="ypp8rvd_o"/><path class="y9fxnc-sk"/><path class="qsa1mwkvw"/><path class="mz737w0my"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:osv-scanner" {...props}></Icon>
