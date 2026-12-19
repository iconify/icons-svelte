<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fk7qitb5j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fk7qitb5j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:ai-token" {...props}></Icon>
