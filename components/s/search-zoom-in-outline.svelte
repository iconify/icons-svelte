<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/a6_sfxbgj.css';
import '../../css/h/haujo7ehs.css';
import '../../css/p/pos8675hd.css';
import '../../css/q/qd1bvo_9m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="a6_sfxbgj"/><path class="haujo7ehs"/><path class="pos8675hd"/><path class="qd1bvo_9m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:search-zoom-in-outline" {...props}></Icon>
