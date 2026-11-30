<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t_9yt1h1b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="t_9yt1h1b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:boxing-glove-filled" {...props}></Icon>
