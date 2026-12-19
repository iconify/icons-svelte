<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cz4zk1-in.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cz4zk1-in"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:audio-recorder" {...props}></Icon>
