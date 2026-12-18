<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/adm5quhcn.css';
import '../../css/d/dsdv4u-lo.css';
import '../../css/b/b10w_8bnw.css';
import '../../css/a/a1u3edbow.css';
import '../../css/q/qwag-nbfa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="adm5quhcn"/><path class="dsdv4u-lo"/><path class="b10w_8bnw"/><path class="a1u3edbow"/><path class="qwag-nbfa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:cube-add" {...props}></Icon>
