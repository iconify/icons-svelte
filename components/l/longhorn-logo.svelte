<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ouv8o1fdd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ouv8o1fdd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:longhorn-logo" {...props}></Icon>
