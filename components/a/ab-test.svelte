<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/q--hylc4u.css';
import '../../css/a/a525xetrr.css';
import '../../css/d/d0fdbdb5j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="q--hylc4u"/><line x1="4.5" x2="9" y1="14" y2="14"/><path class="a525xetrr"/><path class="d0fdbdb5j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:ab-test" {...props}></Icon>
