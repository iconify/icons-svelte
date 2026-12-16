<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oufo_-9-u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oufo_-9-u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:gmail" {...props}></Icon>
