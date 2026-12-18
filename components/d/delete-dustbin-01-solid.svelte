<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/egw6owh4q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="egw6owh4q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:delete-dustbin-01-solid" {...props}></Icon>
