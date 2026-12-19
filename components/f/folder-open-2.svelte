<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jgqxesb3u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jgqxesb3u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-open-2" {...props}></Icon>
