<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uk-_x7bdn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uk-_x7bdn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:worm" {...props}></Icon>
