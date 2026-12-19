<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n0o-e8bgu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n0o-e8bgu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:delete-trash-line" {...props}></Icon>
