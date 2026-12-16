<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ogz9z3gee.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ogz9z3gee"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:xmark" {...props}></Icon>
