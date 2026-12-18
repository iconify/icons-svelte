<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hi9h_tmgw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hi9h_tmgw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:pencil-edit" {...props}></Icon>
