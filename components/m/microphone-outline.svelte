<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/chcyjbxkf.css';
import '../../css/b/bjf-rwbss.css';
import '../../css/b/bbqb_x4-k.css';
import '../../css/u/usg2ox14w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="chcyjbxkf"/><path class="bjf-rwbss"/><path class="bbqb_x4-k"/><path class="usg2ox14w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:microphone-outline" {...props}></Icon>
