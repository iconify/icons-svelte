<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mftew__1g.css';
import '../../css/d/dbhru-m6t.css';
import '../../css/f/fs4xfcb-d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="mftew__1g"/><path class="dbhru-m6t"/><path class="fs4xfcb-d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:mr-4x3" {...props}></Icon>
