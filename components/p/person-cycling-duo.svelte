<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/ixww01tlk.css';
import '../../css/w/wu-p0vb5s.css';
import '../../css/j/jsz_1gutd.css';
import '../../css/w/wgviobw3s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ixww01tlk"/><path class="wm-a wu-p0vb5s"/><path class="jsz_1gutd"/><path class="wgviobw3s wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:person-cycling-duo" {...props}></Icon>
