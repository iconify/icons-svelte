<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vydzqobiz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vydzqobiz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:openai" {...props}></Icon>
