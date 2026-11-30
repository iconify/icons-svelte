<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bf5wkpbjn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bf5wkpbjn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:apollo-graphql-logo" {...props}></Icon>
