<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q56_3oo7l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q56_3oo7l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:web-awesome-logo" {...props}></Icon>
