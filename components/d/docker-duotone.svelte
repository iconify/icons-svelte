<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uneaqk75c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="primary uneaqk75c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:docker-duotone" {...props}></Icon>
