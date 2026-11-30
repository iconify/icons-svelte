<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jw8ihgj7g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jw8ihgj7g primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:type-on-path-duotone" {...props}></Icon>
