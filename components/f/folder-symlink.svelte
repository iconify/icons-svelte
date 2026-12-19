<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qls6xkbis.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qls6xkbis"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-symlink" {...props}></Icon>
