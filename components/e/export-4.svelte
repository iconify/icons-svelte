<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/ycd_3tmsn.css';
import '../../css/s/sgly_2jbe.css';
import '../../css/t/thqu6wrlm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ycd_3tmsn"/><path class="sgly_2jbe"/><path class="thqu6wrlm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:export-4" {...props}></Icon>
