<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lqlx9abjh.css';
import '../../css/a/ajahfdc4i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="lqlx9abjh"/><line x1="8.5" x2="8.5" y1="5" y2="19"/><line x1="2.5" x2="21.5" y1="11" y2="11"/><path class="ajahfdc4i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:gift-card" {...props}></Icon>
