<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nl3kz9h-i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nl3kz9h-i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-compass" {...props}></Icon>
