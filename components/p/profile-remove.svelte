<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/ukiqnejlh.css';
import '../../css/j/jzndzkbjz.css';
import '../../css/n/nowwtabic.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ukiqnejlh"/><path class="jzndzkbjz"/><path class="nowwtabic"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:profile-remove" {...props}></Icon>
