<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t470ndb0l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t470ndb0l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:code-climate-logo" {...props}></Icon>
