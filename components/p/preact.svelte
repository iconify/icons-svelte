<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eknp55boe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eknp55boe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:preact" {...props}></Icon>
