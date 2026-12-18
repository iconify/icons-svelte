<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g4sy6j14v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g4sy6j14v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:refresh" {...props}></Icon>
