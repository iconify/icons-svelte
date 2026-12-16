<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j5l577tko.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j5l577tko"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:circuit-photoresistor" {...props}></Icon>
