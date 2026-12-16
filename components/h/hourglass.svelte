<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/va9e1jb8j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="va9e1jb8j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:hourglass" {...props}></Icon>
