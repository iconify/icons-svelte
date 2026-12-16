<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pbegxu37v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pbegxu37v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:arrow-right" {...props}></Icon>
