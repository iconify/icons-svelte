<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xiv-o-bai.css';
import '../../css/f/fbtw6ubha.css';
import '../../css/f/furo9cekm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xiv-o-bai"/><path class="fbtw6ubha"/><path class="furo9cekm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:waves" {...props}></Icon>
