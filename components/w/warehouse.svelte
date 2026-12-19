<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c75925g7l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c75925g7l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:warehouse" {...props}></Icon>
