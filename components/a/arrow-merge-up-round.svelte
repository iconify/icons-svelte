<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s8psocb9n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s8psocb9n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-merge-up-round" {...props}></Icon>
