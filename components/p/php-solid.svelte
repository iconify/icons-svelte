<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a4ga1utkw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a4ga1utkw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:php-solid" {...props}></Icon>
