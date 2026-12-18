<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l35q20b6v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l35q20b6v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:headphones" {...props}></Icon>
