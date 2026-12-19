<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/ko_cc-yyr.css';
import '../../css/v/vkdf-llgq.css';
import '../../css/b/ba6nalbkz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ko_cc-yyr"/><path class="vkdf-llgq"/><path class="ba6nalbkz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:text-twotone" {...props}></Icon>
