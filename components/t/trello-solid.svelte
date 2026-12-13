<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/khb-_4kja.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="khb-_4kja"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:trello-solid" {...props}></Icon>
