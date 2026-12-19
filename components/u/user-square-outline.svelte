<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/n/na4q1eu6t.css';
import '../../css/x/xs7v6bcbh.css';
import '../../css/n/n7jebibmz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="na4q1eu6t"/><path class="xs7v6bcbh"/><path class="n7jebibmz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:user-square-outline" {...props}></Icon>
