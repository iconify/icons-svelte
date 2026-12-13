<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gc8uvo9py.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gc8uvo9py primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:trello-duotone" {...props}></Icon>
