<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n5qv9x27u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n5qv9x27u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:langchain-logo" {...props}></Icon>
