<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r-46sjbok.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r-46sjbok"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:apache-spark-logo-filled" {...props}></Icon>
