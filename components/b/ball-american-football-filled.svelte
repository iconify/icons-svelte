<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gyq8lmbcc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gyq8lmbcc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:ball-american-football-filled" {...props}></Icon>
