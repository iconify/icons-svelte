<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/m248l5bnw.css';
import '../../css/y/yqbmw5gyy.css';
import '../../css/z/z-fqwdbvr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="m248l5bnw"/><path class="yqbmw5gyy"/><path class="z-fqwdbvr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:rss" {...props}></Icon>
