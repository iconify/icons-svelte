<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a1sy7bb7r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a1sy7bb7r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:bug-x" {...props}></Icon>
