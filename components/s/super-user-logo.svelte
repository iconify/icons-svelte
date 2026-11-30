<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dy9jgz9at.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dy9jgz9at"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:super-user-logo" {...props}></Icon>
