<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lmz0k9grr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lmz0k9grr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:grid-lines-vertical" {...props}></Icon>
