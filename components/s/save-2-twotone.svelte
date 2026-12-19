<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/ui-wq0bgj.css';
import '../../css/v/vdfn3ibgu.css';
import '../../css/z/zx33ln8of.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ui-wq0bgj"/><path class="vdfn3ibgu"/><path class="zx33ln8of"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:save-2-twotone" {...props}></Icon>
