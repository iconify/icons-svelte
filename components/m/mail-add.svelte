<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/nh_9mxbcb.css';
import '../../css/p/ppjtsbbch.css';
import '../../css/a/a1u3edbow.css';
import '../../css/q/qwag-nbfa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nh_9mxbcb"/><path class="ppjtsbbch"/><path class="a1u3edbow"/><path class="qwag-nbfa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:mail-add" {...props}></Icon>
