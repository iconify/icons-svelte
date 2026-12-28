<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/ql0jfub9f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ql0jfub9f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:puzzle" {...props}></Icon>
