<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/ma_4u8mgr.css';
import '../../css/q/qpsrqw02e.css';
import '../../css/d/dzrnw42_k.css';
import '../../css/y/yz4zohens.css';
import '../../css/s/s2-z6prps.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ma_4u8mgr"/><path class="qpsrqw02e"/><path class="dzrnw42_k"/><path class="yz4zohens"/><path class="s2-z6prps"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:cherry" {...props}></Icon>
