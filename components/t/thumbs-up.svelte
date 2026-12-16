<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e4p18j2ox.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e4p18j2ox"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:thumbs-up" {...props}></Icon>
