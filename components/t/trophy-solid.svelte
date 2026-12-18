<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h0iqewihd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="h0iqewihd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:trophy-solid" {...props}></Icon>
