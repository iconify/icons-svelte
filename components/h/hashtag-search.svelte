<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gzuevkb3r.css';
import '../../css/a/ajd5b9ygu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="10" x2="8" y1="3.5" y2="20.5"/><path class="gzuevkb3r"/><line x1="4.5" x2="20.5" y1="9" y2="9"/><path class="ajd5b9ygu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:hashtag-search" {...props}></Icon>
