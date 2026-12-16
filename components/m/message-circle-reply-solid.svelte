<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/toyoribzf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="toyoribzf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:message-circle-reply-solid" {...props}></Icon>
