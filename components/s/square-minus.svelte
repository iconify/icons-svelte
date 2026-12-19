<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nvsnc96cy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nvsnc96cy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-minus" {...props}></Icon>
