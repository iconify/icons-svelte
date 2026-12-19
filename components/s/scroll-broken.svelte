<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/d73v9gb5y.css';
import '../../css/y/yq2w8bbkz.css';
import '../../css/a/agopljb5k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="d73v9gb5y"/><path class="yq2w8bbkz"/><path class="agopljb5k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:scroll-broken" {...props}></Icon>
