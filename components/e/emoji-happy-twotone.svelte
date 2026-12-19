<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/qkllh3m2d.css';
import '../../css/j/j98mfqbwo.css';
import '../../css/b/bu-4kcbdr.css';
import '../../css/g/gqlvb5bzp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qkllh3m2d"/><path class="j98mfqbwo"/><path class="bu-4kcbdr"/><path class="gqlvb5bzp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:emoji-happy-twotone" {...props}></Icon>
