<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/r/rani9crjk.css';
import '../../css/h/hqlerabsn.css';
import '../../css/l/l8f8nkbah.css';
import '../../css/h/hzn9f5b5t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="rani9crjk"/><path class="hqlerabsn"/><path class="l8f8nkbah"/><path class="hzn9f5b5t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:simcard" {...props}></Icon>
