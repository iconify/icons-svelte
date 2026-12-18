<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/s1_tlernm.css';
import '../../css/s/s368qvblr.css';
import '../../css/u/urc3cegrj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="s1_tlernm"/><circle class="s368qvblr"/><path class="urc3cegrj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:autoplay" {...props}></Icon>
