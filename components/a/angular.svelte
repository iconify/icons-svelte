<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o93xzr5ot.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o93xzr5ot"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:angular" {...props}></Icon>
