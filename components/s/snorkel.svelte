<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pwqvn6b1i.css';
import '../../css/x/xhqnm1bvk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pwqvn6b1i"/><path class="xhqnm1bvk"/><line x1="18" x2="20.5" y1="10.5" y2="10.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:snorkel" {...props}></Icon>
