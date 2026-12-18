<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/ln2rl4q1h.css';
import '../../css/i/ianaz7b0e.css';
import '../../css/w/wm9kcqk6p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ln2rl4q1h"/><path class="ianaz7b0e"/><path class="wm9kcqk6p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:folder-upload" {...props}></Icon>
