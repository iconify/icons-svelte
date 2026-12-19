<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vduztywre.css';
import '../../css/m/mq1tr3goi.css';
import '../../css/q/qb_yam79x.css';
import '../../css/b/bmbvncbkm.css';
import '../../css/u/uvukslrpe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vduztywre"/><path class="mq1tr3goi"/><path class="qb_yam79x"/><path class="bmbvncbkm"/><path class="uvukslrpe"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:hedera-hashgraph-hbar-broken" {...props}></Icon>
