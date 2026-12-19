<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/utk8ydmuw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="utk8ydmuw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:boolean-flatten" {...props}></Icon>
