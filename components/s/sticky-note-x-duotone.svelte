<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qo87g83lr.css';
import '../../css/z/zmuljubko.css';
import '../../css/h/hhies5bzr.css';
import '../../css/d/de9oyjbod.css';
import '../../css/o/oswzfrtbd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qo87g83lr"/><path class="zmuljubko"/><path class="hhies5bzr"/><path class="de9oyjbod"/><path class="oswzfrtbd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sticky-note-x-duotone" {...props}></Icon>
