<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bdlu7cbfb.css';
import '../../css/h/h2mph3fhb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bdlu7cbfb"/><path class="h2mph3fhb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:star-contrast" {...props}></Icon>
