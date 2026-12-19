<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jggmz7b7l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jggmz7b7l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-information" {...props}></Icon>
