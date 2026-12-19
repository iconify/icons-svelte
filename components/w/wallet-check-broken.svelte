<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fj1nrtnyi.css';
import '../../css/q/q6pb-z32j.css';
import '../../css/x/xva1i2bwr.css';
import '../../css/c/cnuovxbxi.css';
import '../../css/n/nlfqqub6j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fj1nrtnyi"/><path class="q6pb-z32j"/><path class="xva1i2bwr"/><path class="cnuovxbxi"/><path class="nlfqqub6j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wallet-check-broken" {...props}></Icon>
