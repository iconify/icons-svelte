<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a1_jaobsv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a1_jaobsv primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:golang-duotone" {...props}></Icon>
