<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/g_h9f9bsb.css';
import '../../css/f/fb9bidc5z.css';
import '../../css/u/u8gkuv4uz.css';
import '../../css/f/fpvldyxst.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="g_h9f9bsb"/><path class="fb9bidc5z"/><path class="u8gkuv4uz"/><path class="fpvldyxst"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:video-playlist" {...props}></Icon>
