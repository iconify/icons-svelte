<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xo9bvn1yl.css';
import '../../css/j/jkjezzrey.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="xo9bvn1yl"/><path class="jkjezzrey"/><line x1="14.95" x2="20.5" y1="14.95" y2="20.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:lollipop" {...props}></Icon>
