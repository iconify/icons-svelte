<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9s95pb7m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s9s95pb7m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="simple-icons:turbopack" {...props}></Icon>
