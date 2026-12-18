<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/j5759ybwy.css';
import '../../css/v/vb4h6pmuv.css';
import '../../css/w/wughtdb7x.css';
import '../../css/g/gexeqdtki.css';
import '../../css/w/wqu7cv6dt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="j5759ybwy"/><path class="vb4h6pmuv"/><circle class="wughtdb7x"/><circle class="gexeqdtki"/><circle class="wqu7cv6dt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:watermelon" {...props}></Icon>
