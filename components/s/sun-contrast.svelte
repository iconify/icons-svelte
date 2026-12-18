<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zu_6qmb6g.css';
import '../../css/c/c0b3c8wim.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zu_6qmb6g"/><path class="c0b3c8wim"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:sun-contrast" {...props}></Icon>
