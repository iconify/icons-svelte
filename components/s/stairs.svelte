<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/go2hy8wjc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="go2hy8wjc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:stairs" {...props}></Icon>
