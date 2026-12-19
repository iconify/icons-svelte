<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jcuc98vsf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jcuc98vsf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:office" {...props}></Icon>
