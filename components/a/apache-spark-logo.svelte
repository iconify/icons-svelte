<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ejr8iubau.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ejr8iubau"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:apache-spark-logo" {...props}></Icon>
