<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a3gqpfj8j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a3gqpfj8j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:select-plus" {...props}></Icon>
