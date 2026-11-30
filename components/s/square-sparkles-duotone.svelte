<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xz8mwwu3b.css';
import '../../css/j/jyv91lblq.css';
import '../../css/u/udmcnufuc.css';
import '../../css/m/ms6j1db3d.css';
import '../../css/u/ujdbzbgls.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xz8mwwu3b"/><path class="jyv91lblq"/><path class="udmcnufuc"/><path class="jyv91lblq"/><path class="ms6j1db3d"/><path class="ujdbzbgls"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:square-sparkles-duotone" {...props}></Icon>
