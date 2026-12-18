<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mv00tmboy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mv00tmboy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:sigma" {...props}></Icon>
