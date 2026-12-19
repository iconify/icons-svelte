<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/df3lcyb9b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="df3lcyb9b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hard-drive-simple" {...props}></Icon>
