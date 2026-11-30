<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/c/cf_75jbrh.css';
import '../../css/h/hig4cz66t.css';
import '../../css/f/f_d7t571p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="cf_75jbrh"/><path class="hig4cz66t"/><path class="f_d7t571p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:video-library" {...props}></Icon>
