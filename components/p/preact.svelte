<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r64ud6v8k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r64ud6v8k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:preact" {...props}></Icon>
