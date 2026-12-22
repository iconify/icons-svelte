<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/v/v2-wjsb1q.css';
import '../../css/s/s3uqflb0g.css';
import '../../css/q/qqzcgzbjt.css';
import '../../css/g/g9571pbxs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="v2-wjsb1q"/><path class="s3uqflb0g"/><path class="qqzcgzbjt"/><path class="g9571pbxs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:user-pen" {...props}></Icon>
