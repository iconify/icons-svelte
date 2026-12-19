<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bzdt69x8u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bzdt69x8u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hard-drive-group" {...props}></Icon>
