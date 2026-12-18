<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipq1z-bjh.css';
import '../../css/o/oht7u1b-k.css';
import '../../css/f/fzuv27bdb.css';
import '../../css/a/ar0qz4b6q.css';
import '../../css/w/w117vcc-j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="oht7u1b-k"/><path class="fzuv27bdb"/><path class="ar0qz4b6q"/><path class="w117vcc-j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:user-search" {...props}></Icon>
