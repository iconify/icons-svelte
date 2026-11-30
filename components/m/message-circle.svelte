<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/adn0f_yhh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="adn0f_yhh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:message-circle" {...props}></Icon>
